<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t4vm3tbbu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t4vm3tbbu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:vault-2" {...props}></Icon>
