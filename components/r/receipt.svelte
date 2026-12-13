<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sn7_7dbur.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sn7_7dbur"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:receipt" {...props}></Icon>
