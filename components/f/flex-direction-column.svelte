<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ewc7mbbph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ewc7mbbph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flex-direction-column" {...props}></Icon>
