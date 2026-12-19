<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5a0bmbau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c5a0bmbau"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brush-2" {...props}></Icon>
