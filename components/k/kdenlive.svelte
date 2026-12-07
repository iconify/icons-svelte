<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gjw244z6s.css';
import '../../css/i/ixg089brt.css';
import '../../css/f/fjg6ieggq.css';
import '../../css/j/je5l7jlym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="gjw244z6s"/><path class="ixg089brt"/><path class="fjg6ieggq"/><path class="je5l7jlym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:kdenlive" {...props}></Icon>
