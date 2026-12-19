<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bij_s99fj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bij_s99fj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-search" {...props}></Icon>
