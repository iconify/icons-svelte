<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/quek7ybvd.css';
import '../../css/n/naa3arbyb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="quek7ybvd"/><path class="naa3arbyb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:folder-contrast" {...props}></Icon>
