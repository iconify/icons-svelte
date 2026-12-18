<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fmwuxxb3p.css';
import '../../css/c/cguj2tt7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fmwuxxb3p"/><path class="cguj2tt7j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-bar-up-contrast" {...props}></Icon>
