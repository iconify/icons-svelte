<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/brm5htk_m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="brm5htk_m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:etcd-wordmark" {...props}></Icon>
