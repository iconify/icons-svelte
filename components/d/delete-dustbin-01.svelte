<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uxtb3obkt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uxtb3obkt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:delete-dustbin-01" {...props}></Icon>
