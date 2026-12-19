<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtgggzb5l.css';
import '../../css/e/e09loeswr.css';
import '../../css/j/js8f_3i6a.css';
import '../../css/f/fq_u95brz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rtgggzb5l"/><path class="e09loeswr"/><path class="js8f_3i6a"/><path class="fq_u95brz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-remove-broken" {...props}></Icon>
