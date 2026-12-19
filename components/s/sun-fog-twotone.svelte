<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ui2b26b5w.css';
import '../../css/k/kpzwsbhme.css';
import '../../css/k/k-7z7pomu.css';
import '../../css/s/sib4j742x.css';
import '../../css/i/izytfilfn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ui2b26b5w"/><path class="kpzwsbhme"/><path class="k-7z7pomu"/><path class="sib4j742x"/><path class="izytfilfn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sun-fog-twotone" {...props}></Icon>
