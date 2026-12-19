<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fcz1ehrwp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fcz1ehrwp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:box-open" {...props}></Icon>
