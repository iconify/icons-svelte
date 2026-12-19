<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/f/f-7y80_hs.css';
import '../../css/s/s8jw6hbyz.css';
import '../../css/p/pm3yk0byw.css';
import '../../css/j/jgpcx2bxn.css';
import '../../css/e/easaxhbgs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="f-7y80_hs"/><path class="s8jw6hbyz"/><path class="pm3yk0byw"/><path class="jgpcx2bxn"/><path class="easaxhbgs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:blur" {...props}></Icon>
