<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ie1fwcbtn.css';
import '../../css/a/ab-lpcrdx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ie1fwcbtn"/><path class="ab-lpcrdx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:flag-contrast" {...props}></Icon>
