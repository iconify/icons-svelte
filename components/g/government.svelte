<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mo-8d_kvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mo-8d_kvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:government" {...props}></Icon>
