<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m69bsdb-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m69bsdb-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:crown-winner-king" {...props}></Icon>
