<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eqbvht5pc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="eqbvht5pc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:einvault-light" {...props}></Icon>
