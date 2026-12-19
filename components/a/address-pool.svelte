<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pia3lbbhr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pia3lbbhr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:address-pool" {...props}></Icon>
