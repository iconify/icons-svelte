<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iz84v7i7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iz84v7i7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:color-ai" {...props}></Icon>
