<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/ltn0mxcqy.css';
import '../../css/x/x6j_4zsqb.css';
import '../../css/w/wutjzvb8z.css';
import '../../css/l/loyu8obtu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ltn0mxcqy"/><path class="x6j_4zsqb"/><circle class="wutjzvb8z"/><path class="loyu8obtu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:passkey" {...props}></Icon>
