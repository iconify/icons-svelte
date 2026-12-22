<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jz0hnacxf.css';
import '../../css/n/nvd09szuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="jz0hnacxf"/><path class="nvd09szuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:circle-dollar-sign-off-filled" {...props}></Icon>
