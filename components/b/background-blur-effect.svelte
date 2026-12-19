<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pauyau40o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pauyau40o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:background-blur-effect" {...props}></Icon>
