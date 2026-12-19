<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h7fq3z3sj.css';
import '../../css/j/jrxwwdrxe.css';
import '../../css/p/po7410n6h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h7fq3z3sj"/><path class="jrxwwdrxe"/><path class="po7410n6h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-security-broken" {...props}></Icon>
