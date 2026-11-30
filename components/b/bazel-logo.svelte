<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awmv_tcjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="awmv_tcjp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bazel-logo" {...props}></Icon>
