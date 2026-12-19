<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t4z04nbml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t4z04nbml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-simple" {...props}></Icon>
