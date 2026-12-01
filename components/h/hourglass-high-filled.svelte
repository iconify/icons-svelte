<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ul3qidcer.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ul3qidcer"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:hourglass-high-filled" {...props}></Icon>
