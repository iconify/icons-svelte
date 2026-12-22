<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/p/pmst4bhhl.css';
import '../../css/t/tusk5y6rw.css';
import '../../css/p/pfr7fib0p.css';
import '../../css/g/gqxkg40oj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pmst4bhhl"/><path class="tusk5y6rw"/><path class="pfr7fib0p"/><path class="gqxkg40oj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:drama-duotone" {...props}></Icon>
