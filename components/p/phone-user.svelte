<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dilqj7bht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dilqj7bht"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-user" {...props}></Icon>
