<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/midlw1bxm.css';
import '../../css/h/haeajcjpi.css';
import '../../css/e/ettzxw6bj.css';
import '../../css/n/noyz8j3kg.css';
import '../../css/d/dk5u6wblk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="midlw1bxm"/><path class="haeajcjpi"/><path class="ettzxw6bj"/><path class="noyz8j3kg"/><path class="dk5u6wblk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-cloud-broken" {...props}></Icon>
