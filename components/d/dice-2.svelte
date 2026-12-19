<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k6mr10_ck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k6mr10_ck"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dice-2" {...props}></Icon>
