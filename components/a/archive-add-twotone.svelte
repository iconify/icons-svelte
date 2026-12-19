<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fj-6xh4wb.css';
import '../../css/u/u04-kfb0b.css';
import '../../css/a/ax-czneff.css';
import '../../css/f/f_lg2lbcd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><g class="fj-6xh4wb"><path class="u04-kfb0b"/><path class="ax-czneff"/></g><path class="f_lg2lbcd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-add-twotone" {...props}></Icon>
