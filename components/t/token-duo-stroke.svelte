<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uzd4ezirw.css';
import '../../css/i/iubxm5btv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uzd4ezirw"/><path class="iubxm5btv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:token-duo-stroke" {...props}></Icon>
