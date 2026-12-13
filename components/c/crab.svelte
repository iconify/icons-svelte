<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mks8qccar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mks8qccar"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:crab" {...props}></Icon>
