<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l15s3kb_w.css';
import '../../css/j/j1cf41bzj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l15s3kb_w"/><path class="j1cf41bzj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:toggle-on" {...props}></Icon>
