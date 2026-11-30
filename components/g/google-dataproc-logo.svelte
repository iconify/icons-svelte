<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t_ir12usx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t_ir12usx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-dataproc-logo" {...props}></Icon>
