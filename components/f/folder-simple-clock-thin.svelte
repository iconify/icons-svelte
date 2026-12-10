<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/guru-dkmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="guru-dkmu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-simple-clock-thin" {...props}></Icon>
