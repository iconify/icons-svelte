<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lu1th4bpj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lu1th4bpj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-text-align-top-center" {...props}></Icon>
