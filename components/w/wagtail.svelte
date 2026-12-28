<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fr6bkjbnp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="fr6bkjbnp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:wagtail" {...props}></Icon>
