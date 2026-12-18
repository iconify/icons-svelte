<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oy3iymb7t.css';
import '../../css/g/gicd6abdk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oy3iymb7t"/><path class="gicd6abdk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:globe-contrast" {...props}></Icon>
