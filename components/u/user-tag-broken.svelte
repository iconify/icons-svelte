<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/p-wuf8bic.css';
import '../../css/d/duz080bes.css';
import '../../css/z/z-8fmilvq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p-wuf8bic"/><path class="duz080bes"/><path class="z-8fmilvq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-tag-broken" {...props}></Icon>
