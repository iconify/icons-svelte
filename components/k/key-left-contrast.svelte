<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s26eh4bgy.css';
import '../../css/v/vaapkwpxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s26eh4bgy"/><path class="vaapkwpxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:key-left-contrast" {...props}></Icon>
