<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fqzv37bpt.css';
import '../../css/u/uyjnhbb5a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fqzv37bpt"/><path class="uyjnhbb5a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:ufo-contrast" {...props}></Icon>
