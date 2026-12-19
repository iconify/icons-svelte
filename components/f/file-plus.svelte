<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zkw7o58ht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zkw7o58ht"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-plus" {...props}></Icon>
