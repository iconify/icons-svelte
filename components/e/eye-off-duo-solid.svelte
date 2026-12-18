<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/c/cpt00lb1h.css';
import '../../css/r/rcvzy86sz.css';
import '../../css/x/xb8tqqbbt.css';
import '../../css/v/v_douhbzr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="cpt00lb1h"/><path class="rcvzy86sz"/><path class="xb8tqqbbt"/></g><path class="v_douhbzr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eye-off-duo-solid" {...props}></Icon>
