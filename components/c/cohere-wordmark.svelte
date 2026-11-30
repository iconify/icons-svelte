<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p4ydjqa8r.css';
import '../../css/t/t3l6nz6dc.css';
import '../../css/k/kk100x9nw.css';
import '../../css/b/bqcfmhn6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="p4ydjqa8r"/><path class="t3l6nz6dc"/><path class="kk100x9nw"/><path class="bqcfmhn6a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:cohere-wordmark" {...props}></Icon>
