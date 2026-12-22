<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oyw0rj3ba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oyw0rj3ba"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chevron-down" {...props}></Icon>
