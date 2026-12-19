<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p21h2ngwg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p21h2ngwg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:data-pool" {...props}></Icon>
