<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cp7zdzblz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cp7zdzblz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-up-l" {...props}></Icon>
