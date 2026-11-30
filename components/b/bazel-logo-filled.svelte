<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qvz2w7xaz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qvz2w7xaz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bazel-logo-filled" {...props}></Icon>
