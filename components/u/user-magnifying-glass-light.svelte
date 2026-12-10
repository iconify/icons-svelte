<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xl52o9bpj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="xl52o9bpj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-magnifying-glass-light" {...props}></Icon>
