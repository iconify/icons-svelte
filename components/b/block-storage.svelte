<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ldk811m7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ldk811m7t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:block-storage" {...props}></Icon>
