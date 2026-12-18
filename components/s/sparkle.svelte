<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vtwcx6b7p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vtwcx6b7p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:sparkle" {...props}></Icon>
