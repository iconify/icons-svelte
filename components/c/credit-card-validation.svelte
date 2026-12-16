<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/trl6e2b2d.css';
import '../../css/c/casbshb-u.css';
import '../../css/r/rmywdhy2q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="trl6e2b2d"/><path class="casbshb-u"/><path class="rmywdhy2q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:credit-card-validation" {...props}></Icon>
