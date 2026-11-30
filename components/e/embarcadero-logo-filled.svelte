<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/civ3mpkqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="civ3mpkqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:embarcadero-logo-filled" {...props}></Icon>
