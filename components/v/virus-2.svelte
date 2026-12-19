<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fqhcif07x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fqhcif07x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:virus-2" {...props}></Icon>
