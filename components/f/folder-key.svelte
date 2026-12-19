<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kzt_h2jsx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kzt_h2jsx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-key" {...props}></Icon>
