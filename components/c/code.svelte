<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bpv2gu4vd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bpv2gu4vd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:code" {...props}></Icon>
