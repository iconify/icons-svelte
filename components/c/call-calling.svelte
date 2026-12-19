<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/d/d2qqsnbjy.css';
import '../../css/l/lg9bhyb3j.css';
import '../../css/c/cpr5gcckt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="d2qqsnbjy"/><path class="lg9bhyb3j"/><path class="cpr5gcckt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:call-calling" {...props}></Icon>
