<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/z/zzpwdmbdo.css';
import '../../css/c/cidikfavb.css';
import '../../css/b/bo4u9nbst.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="zzpwdmbdo"/><path class="cidikfavb"/><path class="bo4u9nbst"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:component" {...props}></Icon>
