<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x86nxqbsx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x86nxqbsx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:syringe" {...props}></Icon>
