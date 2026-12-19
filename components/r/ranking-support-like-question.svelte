<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/oivtx-b9j.css';
import '../../css/q/qacpp6n-y.css';
import '../../css/p/pjdvedsrx.css';
import '../../css/c/cd5mfpgqy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oivtx-b9j"/><path class="qacpp6n-y"/><path class="pjdvedsrx"/><path class="cd5mfpgqy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ranking-support-like-question" {...props}></Icon>
