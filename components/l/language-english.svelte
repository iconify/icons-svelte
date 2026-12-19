<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrsgjy7bg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nrsgjy7bg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:language-english" {...props}></Icon>
