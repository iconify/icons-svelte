<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ne6qvg6tg.css';
import '../../css/s/sqyv0rbqp.css';
import '../../css/a/a9_u9nbpw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="ne6qvg6tg"/><path class="sqyv0rbqp"/><path class="a9_u9nbpw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ax-4x3" {...props}></Icon>
