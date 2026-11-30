<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z7zia67xl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z7zia67xl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vitess-logo" {...props}></Icon>
