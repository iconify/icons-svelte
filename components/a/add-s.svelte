<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n9c-k_bcv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n9c-k_bcv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:add-s" {...props}></Icon>
