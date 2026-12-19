<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sofkeibcr.css';
import '../../css/x/x5pkyrb8x.css';
import '../../css/f/fj2k8cc3y.css';
import '../../css/j/jzkbnaceu.css';
import '../../css/b/bac-qnlcf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sofkeibcr"/><path class="x5pkyrb8x"/><path class="fj2k8cc3y"/><path class="jzkbnaceu"/><path class="bac-qnlcf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:security-card-broken" {...props}></Icon>
