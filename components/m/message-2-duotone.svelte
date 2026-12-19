<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/q/qd-wqoztb.css';
import '../../css/l/ljtrztbdy.css';
import '../../css/p/paiqlcboj.css';
import '../../css/o/owyoo7bbj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="qd-wqoztb"/><path class="ljtrztbdy"/></g><path class="paiqlcboj"/><path class="owyoo7bbj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-2-duotone" {...props}></Icon>
