<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f0k069-_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f0k069-_f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:swift" {...props}></Icon>
