<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f_ccy9btj.css';
import '../../css/r/r_3ginenc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f_ccy9btj"/><path class="r_3ginenc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bookmark-duo-stroke" {...props}></Icon>
