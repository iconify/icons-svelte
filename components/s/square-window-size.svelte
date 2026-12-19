<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/is0ghtbfs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="is0ghtbfs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-window-size" {...props}></Icon>
