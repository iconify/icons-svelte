<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/doylmfbyg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="doylmfbyg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:sunex-fish-s15-200" {...props}></Icon>
