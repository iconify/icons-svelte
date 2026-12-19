<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iaras6but.css';
import '../../css/a/afhjqfces.css';
import '../../css/n/nia64bbvq.css';
import '../../css/h/hewjrdbvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iaras6but"/><path class="afhjqfces"/><path class="nia64bbvq"/><path class="hewjrdbvy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-status" {...props}></Icon>
