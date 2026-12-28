<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pe8yp1_-l.css';
import '../../css/u/u9a45yb1d.css';
import '../../css/a/ayld08psy.css';
import '../../css/w/wqbe3ebnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="pe8yp1_-l"/><path class="u9a45yb1d"/><path class="ayld08psy"/><path class="wqbe3ebnz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:imba-wordmark" {...props}></Icon>
