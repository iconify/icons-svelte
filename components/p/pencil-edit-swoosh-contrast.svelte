<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uif3ozb8p.css';
import '../../css/t/t18ho3i3p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uif3ozb8p"/><path class="t18ho3i3p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-edit-swoosh-contrast" {...props}></Icon>
