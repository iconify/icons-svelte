<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uf4rp_ulo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uf4rp_ulo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-check" {...props}></Icon>
