<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b6f1r9iwt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b6f1r9iwt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:eye" {...props}></Icon>
