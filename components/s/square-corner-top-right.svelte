<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kzl4oqbra.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kzl4oqbra"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-corner-top-right" {...props}></Icon>
