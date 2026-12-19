<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/li2a9qbos.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="li2a9qbos"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bezier-ease-in-back" {...props}></Icon>
