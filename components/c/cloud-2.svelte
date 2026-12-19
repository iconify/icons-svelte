<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pw2gz8o-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pw2gz8o-w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-2" {...props}></Icon>
