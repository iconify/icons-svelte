<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jeot6faxm.css';
import '../../css/s/sgq0b97yy.css';
import '../../css/b/btzfeyvvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":280,"height":280,"left":186,"top":350};
const content = `<rect class="jeot6faxm"/><path class="sgq0b97yy"/><path class="btzfeyvvf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:astro-engine" {...props}></Icon>
