<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zl6o0db0f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zl6o0db0f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-none" {...props}></Icon>
