<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v8u0jbivf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v8u0jbivf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clion-logo" {...props}></Icon>
