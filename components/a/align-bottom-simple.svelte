<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a5zwclb7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a5zwclb7j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-bottom-simple" {...props}></Icon>
