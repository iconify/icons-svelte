<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kjbejob0g.css';
import '../../css/d/dna3o7uak.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kjbejob0g"/><path class="dna3o7uak"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-down-contrast" {...props}></Icon>
