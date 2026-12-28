<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rpwtn6ban.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rpwtn6ban"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:o2" {...props}></Icon>
