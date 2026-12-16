<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mat10lbur.css';
import '../../css/n/nn1vofnlb.css';
import '../../css/i/i4-okgbuy.css';
import '../../css/j/j14v8mbeb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mat10lbur wm-k"/><path class="nn1vofnlb wm-k"/><path class="i4-okgbuy wm-k"/><path class="j14v8mbeb wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:ham" {...props}></Icon>
