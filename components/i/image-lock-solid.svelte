<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iinemy-ff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iinemy-ff"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:image-lock-solid" {...props}></Icon>
