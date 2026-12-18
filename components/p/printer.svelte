<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aj7pmsbei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aj7pmsbei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:printer" {...props}></Icon>
