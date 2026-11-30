<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/phv1_m8oj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="phv1_m8oj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codecademy-logo" {...props}></Icon>
