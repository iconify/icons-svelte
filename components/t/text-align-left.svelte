<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f_vn1gbcx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f_vn1gbcx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:text-align-left" {...props}></Icon>
