<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h9lm7-v2o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h9lm7-v2o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:hourglass-empty-filled" {...props}></Icon>
