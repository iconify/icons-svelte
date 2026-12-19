<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/npt8x5qxw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="npt8x5qxw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-x" {...props}></Icon>
