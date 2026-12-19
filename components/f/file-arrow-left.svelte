<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nb5onub7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nb5onub7b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-arrow-left" {...props}></Icon>
