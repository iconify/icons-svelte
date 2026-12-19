<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/obw47mbhx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="obw47mbhx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-markdown" {...props}></Icon>
