<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/utrac7klg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="utrac7klg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-search-corner" {...props}></Icon>
