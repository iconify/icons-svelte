<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l0sgeebva.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l0sgeebva"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-arrow-up-2" {...props}></Icon>
