<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jydxd4bce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jydxd4bce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:italic" {...props}></Icon>
