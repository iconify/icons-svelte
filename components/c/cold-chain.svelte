<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xcps8vuzd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xcps8vuzd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:cold-chain" {...props}></Icon>
