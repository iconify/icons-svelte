<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cc77yz7cx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cc77yz7cx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:convert-service" {...props}></Icon>
