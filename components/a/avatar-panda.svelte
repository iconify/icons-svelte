<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/a/awzu1b4-x.css';
import '../../css/w/wbyin8b5v.css';
import '../../css/g/gb1wc_jjz.css';
import '../../css/t/th8f4cgxp.css';
import '../../css/j/jzsm1wbqq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="awzu1b4-x wm-shadow"/><path class="wbyin8b5v wm-shadow"/><path class="gb1wc_jjz"/><path class="th8f4cgxp"/><path class="jzsm1wbqq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:avatar-panda" {...props}></Icon>
