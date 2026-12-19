<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i82qi3b8w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i82qi3b8w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-3" {...props}></Icon>
