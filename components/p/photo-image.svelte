<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v56atdb9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v56atdb9g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:photo-image" {...props}></Icon>
