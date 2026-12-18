<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jhpwnwgsz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jhpwnwgsz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:paperclip" {...props}></Icon>
