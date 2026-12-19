<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dy80idbke.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dy80idbke"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-angular-6" {...props}></Icon>
