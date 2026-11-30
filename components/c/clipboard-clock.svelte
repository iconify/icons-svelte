<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fbas2enip.css';
import '../../css/l/l3g10cbat.css';
import '../../css/s/s3995292q.css';
import '../../css/t/tvo4jqbvm.css';
import '../../css/t/to9rd8bqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fbas2enip"/><path class="l3g10cbat"/><path class="s3995292q"/><path class="tvo4jqbvm"/><path class="to9rd8bqg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clipboard-clock" {...props}></Icon>
